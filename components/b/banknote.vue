<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmhopab7e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmhopab7e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:banknote" /></template>
