<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hkn08n7or.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hkn08n7or"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:maintenance" /></template>
