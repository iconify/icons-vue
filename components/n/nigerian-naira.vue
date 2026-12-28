<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wmdjflbne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wmdjflbne"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:nigerian-naira" /></template>
