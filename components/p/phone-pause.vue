<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fkmb8ybcw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fkmb8ybcw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone-pause" /></template>
