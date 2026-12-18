<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zu_6qmb6g.css';
import '../../css/c/c0b3c8wim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zu_6qmb6g"/><path class="c0b3c8wim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sun-contrast" /></template>
