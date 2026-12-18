<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hqz1ibc7a.css';
import '../../css/z/zi3trdbib.css';
import '../../css/c/c5iyckfjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hqz1ibc7a"/><path class="zi3trdbib"/><path class="c5iyckfjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:x-com-duo-stroke" /></template>
