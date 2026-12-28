<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d_mt7sbhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d_mt7sbhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:person" /></template>
