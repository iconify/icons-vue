<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hcuw-vbxa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hcuw-vbxa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:stretching" /></template>
