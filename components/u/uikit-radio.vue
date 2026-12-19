<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ldzh11r5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldzh11r5m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-radio" /></template>
