<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zy_7j3bjg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zy_7j3bjg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-12" /></template>
