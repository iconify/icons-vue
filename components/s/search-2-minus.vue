<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/chbavtbgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="chbavtbgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-2-minus" /></template>
