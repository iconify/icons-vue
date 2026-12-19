<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c5vmss_6p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c5vmss_6p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:address-book-tabs" /></template>
