<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zedt72slg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zedt72slg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-center-horiz" /></template>
