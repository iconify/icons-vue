<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uf_uq8mbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uf_uq8mbi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:icon-ai" /></template>
