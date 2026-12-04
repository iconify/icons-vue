<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vuq955bbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vuq955bbo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:mouse-pointer-2" /></template>
