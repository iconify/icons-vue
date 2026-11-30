<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cqqgvwb6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cqqgvwb6k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:reactive-resume-logo-filled" /></template>
