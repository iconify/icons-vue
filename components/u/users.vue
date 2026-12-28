<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fkh2jeviy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fkh2jeviy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:users" /></template>
