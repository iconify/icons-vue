<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hh7tztbtn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hh7tztbtn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:arrow-big-left" /></template>
