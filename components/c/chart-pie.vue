<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c6l3tcbkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c6l3tcbkq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chart-pie" /></template>
