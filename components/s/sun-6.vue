<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mhk4hn2ud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mhk4hn2ud"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sun-6" /></template>
