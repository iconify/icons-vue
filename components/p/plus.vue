<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qxai0bnte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qxai0bnte"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:plus" /></template>
