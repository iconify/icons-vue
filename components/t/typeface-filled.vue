<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h-av0lbsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h-av0lbsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:typeface-filled" /></template>
