<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zdwe2kb1f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zdwe2kb1f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:router-modem-2" /></template>
