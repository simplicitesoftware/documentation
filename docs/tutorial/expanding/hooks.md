---
sidebar_position: 30
title: 2.12. Coding business rules
---

Building the "Order Management" Training App : Coding business rules - Hooks
============================================================================

:::note[Prerequisite]

[The Order object has a state model](/tutorial/expanding/states) and [Product object has an Action](/tutorial/expanding/actions)

:::

What is a Hook?
---------------

In Simplicité, Hooks allow you to extend the default behavior of business objects by overriding key lifecycle methods
in Java or JavaScript, enabling advanced custom logic and processing...

[Learn more](/docs/core/hooks/businessobject-code-hooks)

Adding business rules to the Order Business object
--------------------------------------------------

### The order quantity cannot be less than 0

To add this business rule, override the `postValidate` hook by following the steps below:

1. Open the **TrnOrder** Object :
   - Via the list of Orders, click on the _Go to object definition_ button
     ![](img/hooks/goto-definition.png)
     > This is available if your designer user is granted to TRN_SUPERADMIN
   - Via the **Business objects > Business objects** menu
2. Click **Edit code**, select **Java** and click **Confirm**
   ![](img/hooks/edit-code.png)
3. Override the `postValidate` method with the following implementation :
   > The `postValidate` hook is called after the platform's `validate()` and is used to to add validation rules. For more information, see [Hooks](/docs/core/hooks/businessobject-code-hooks#pre-and-post-validation-hooks)

   ```java
   package com.simplicite.objects.Training;

   import java.util.*;

   import com.simplicite.util.*;
   import com.simplicite.util.exceptions.*;
   import com.simplicite.util.tools.*;

   /**
   * Business object TrnOrder
   */
   public class TrnOrder extends ObjectDB {
      private static final long serialVersionUID = 1L;
      
      @Override
      public List<String> postValidate() {
         List<String> msgs = new ArrayList<String>();
         if (getField("trnOrdQuantity").getInt(0) <= 0){
            // Add an error message
            msgs.add(Message.formatError("Invalid quantity", null, "trnOrdQuantity"));
         }
         return msgs;
      }	

   }
   ```

4. Click **Save** or use the keyboard shortcut : <kbd>Ctrl</kbd>+<kbd>S</kbd>

### The order quantity cannot exceed the product's amount of stock

The stock is only checked until the order is accepted: once it is validated, its quantity has already been taken out of the stock,
so checking it again could wrongly block its shipping. Cancelling an order is never refused either.

To add this business rule, update the `postValidate` hook by following the steps below :

1. Add the Product's **Stock** field to the Order object
   > For a detailed guide, see : [Adding a joined field](/tutorial/expanding/calculated-fields#add-the-product-price-field-to-the-order-business-object)
2. Click **Edit code** on the **TrnOrder** object's form
3. Add the `hasTakenStock` method and update the `postValidate()` implementation :

   ```java
   /** Validated and shipped orders have taken their quantity out of the stock */
   private static boolean hasTakenStock(String status) {
       return "V".equals(status) || "S".equals(status);
   }

   @Override
   public List<String> postValidate() {
       List<String> msgs = new ArrayList<String>();
       if (getField("trnOrdQuantity").getInt(0) <= 0){
           // Add an error message
           msgs.add(Message.formatError("Invalid quantity", null, "trnOrdQuantity"));
       }
       // Check : quantity > stock, only until the order is accepted and unless it is cancelled
       if (!hasTakenStock(getOldStatus()) && !"C".equals(getStatus())
               && getField("trnOrdQuantity").getInt(0) > getField("trnPrdStock").getInt(0)) {
           msgs.add(Message.formatError("Insufficient stock", null, "trnOrdQuantity"));
       }
       return msgs;
   }
   ```

### Implement back-end code for the Product's "Increase Stock" action {#increase-stock-method}

To implement back-end code for the Increase stock action, follow the steps below:

1. In the **Business objects > Actions** menu, open **Increase Stock**
   ![](img/hooks/action-list.png)
2. Update the Action's information like so:
   - Execution : **Back**
   - Method : **increaseStock**
   - URL : **empty**
   ![](img/hooks/action-form.png)
3. Click **Save & Close**
4. In the **Business objects > Business objects** menu, open **TrnProduct**
5. Click **Edit code**, select **Java** and click **Confirm**
6. Declare the `increaseStock` method in the `TrnProduct` class

   ```java
   public String increaseStock() {
       ObjectField stock = getField("trnPrdStock");
       int before = stock.getInt(0);
       stock.setValue(before + 10);

       // save() only writes: call validate() first to apply the same rules as the form
       List<String> errors = validate();
       if (!Tool.isEmpty(errors)) {
           stock.setValue(before);
           return errors.get(0);
       }
       save();
       return Message.formatInfo(null, "10 units added to the stock", null);
   }
   ```

   The returned text is displayed to the user.

7. Click **Save** or use the keyboard shortcut : <kbd>Ctrl</kbd>+<kbd>S</kbd>

### Update the Product's stock when an Order is validated or cancelled {#decrease-stock}

The stock must be decreased when an order is validated, and given back if a validated order is cancelled.
To add this business rule, override the `postUpdate` hook by following the steps below:

1. Open the **Code editor** :
   - Via the shortcut :
     ![](img/hooks/code-editor.png)
   - Via the keyboard shortcut : <kbd>Alt</kbd>+<kbd>X</kbd>
2. Open the **TrnOrder** Class
   ![](img/hooks/order-class.png)
3. Add the `moveStock` method and override the `postUpdate` hook:
   > Use <kbd>Ctrl</kbd>+<kbd>Space</kbd> to browse code snippets

   ```java
   /** Adds delta to the stock of the product of this order */
   private void moveStock(int delta) throws GetException, ValidateException, SaveException {
       String productId = getFieldValue("trnOrdPrdId");
       // Separate instance of the product, closed at the end of the block
       try (BusinessObject product = getGrant().getBusinessObject("TrnProduct")) {
           // The rule updates the stock even if the user is not allowed to update products
           product.withCRUD(false, true, true, false);
           int stock = product.get(productId).getField("trnPrdStock").getInt(0);
           product.forUpdate(productId)
               .withValue("trnPrdStock", stock + delta)
               .validateAndSave();
       }
   }

   @Override
   public String postUpdate() {
       boolean before = hasTakenStock(getOldStatus());
       boolean after = hasTakenStock(getStatus());
       int quantity = getField("trnOrdQuantity").getInt(0);
       try {
           if (!before && after)
               moveStock(-quantity); // validation: take the quantity
           else if (before && !after)
               moveStock(quantity);  // cancellation: give it back
       }
       catch (GetException | ValidateException | SaveException e) {
           AppLog.error(e, getGrant());
           // By default the order is already written: tell the user that the stock is now wrong
           return Message.formatError(null, "The stock could not be updated: " + e.getMessage(), "trnOrdState");
       }
       return super.postUpdate();
   }
   ```

   > `postUpdate` runs after the order has been written: with the default configuration, it cannot refuse the validation any more.
   > A rule that must block the save belongs in `postValidate`.
   >
   > To learn more about working with another record, see [BusinessObject builder](/docs/core/codexamples/businessobject-builder).

Test the Business rules with the usertest User
----------------------------------------------

Clear the platform's cache and log in using **usertest**
> For a detailed step-by-step, see : [Testing the User](/tutorial/getting-started/user#activating-and-testing-the-user)

:::tip[Success]

- When creating an Order with a negative quantity, an error occurs

![](img/hooks/success-invalid.png)

- When creating an Order with a quantity exceeding the product's amount of stock, an error occurs

![](img/hooks/success-amount.png)

- When clicking on "Increase stock" on a Product, upon confirmation, it's stock is incremented by 10
- When an Order is Validated the quantity is deducted from the Product's stock
- When a validated Order is cancelled, the quantity is added back to the stock

:::
