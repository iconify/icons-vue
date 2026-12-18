<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d52ad3qvf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d52ad3qvf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bulb-on" /></template>
