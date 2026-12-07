<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ki5v5ebgw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="ki5v5ebgw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:book-with-cover-text-in-slot" /></template>
