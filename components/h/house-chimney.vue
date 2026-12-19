<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h08zojbny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h08zojbny"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:house-chimney" /></template>
