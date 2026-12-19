<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ue4brygmw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ue4brygmw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:window-star" /></template>
