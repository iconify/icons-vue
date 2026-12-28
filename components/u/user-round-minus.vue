<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hqam6-h6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hqam6-h6f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:user-round-minus" /></template>
