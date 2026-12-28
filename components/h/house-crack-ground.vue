<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utfye5bfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="utfye5bfw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:house-crack-ground" /></template>
