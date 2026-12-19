<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tr1yh880y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tr1yh880y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:triangle-dot" /></template>
