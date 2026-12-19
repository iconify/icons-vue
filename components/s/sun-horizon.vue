<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tnivq52js.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tnivq52js"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-horizon" /></template>
