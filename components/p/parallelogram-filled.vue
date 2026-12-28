<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wkepn8bks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wkepn8bks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:parallelogram-filled" /></template>
