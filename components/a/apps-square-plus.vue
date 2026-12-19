<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zht9kxbih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zht9kxbih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-square-plus" /></template>
