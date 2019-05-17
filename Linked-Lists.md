Linked list are a type a data structure, they are are linear collections of data that consist of nodes with data and pointers.

## Analogy: thank u next - Arianna Grande
A very good analogy to understand linked list is the thank u song from Ariana Grande. This idea was brought by Ali Spittel in this article https://dev.to/aspittel/thank-u-next-an-introduction-to-linked-lists-4pph

## Why?
Although linked list are not the most efficient data structure they have at least one advantage compare to arrays.

If we add a new item at the beginning of an array, we need to increment the index of all the other items in the array. This is because the indexes are linked to a numeric scale starting at zero.

With a linked list, however, if we add a new node at the beginning, it’s a very simple a operation since only the newly added node needs to hold a reference to the next node. The rest of the list remains unchanged. This is because linked list nodes are “relative in space”. They only care about who’s next.