<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ho1uqumcs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ho1uqumcs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-horiz-wrap-center" /></template>
