<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pxq6yyjcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pxq6yyjcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:autocannon-logo-filled" /></template>
