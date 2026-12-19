<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qa33i63ps.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qa33i63ps"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:moon-full" /></template>
