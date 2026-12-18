<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t387prbnt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t387prbnt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:speaker-on" /></template>
