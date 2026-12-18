<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p-tjw2yxe.css';
import '../../css/x/xpetx2bhi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p-tjw2yxe"/><path class="xpetx2bhi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:figma-duo-solid" /></template>
