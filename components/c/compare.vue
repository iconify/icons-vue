<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/trccwbb4q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="trccwbb4q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:compare" /></template>
