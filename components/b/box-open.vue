<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fcz1ehrwp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fcz1ehrwp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:box-open" /></template>
