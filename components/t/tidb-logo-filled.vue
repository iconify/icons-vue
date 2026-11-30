<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zt6mxcchs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zt6mxcchs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tidb-logo-filled" /></template>
