<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mgzj44voe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mgzj44voe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:monitor" /></template>
