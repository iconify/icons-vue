<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p71cx2bzv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p71cx2bzv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:review" /></template>
