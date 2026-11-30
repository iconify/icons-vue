<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wsw9_lbda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wsw9_lbda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:freecodecamp-logo" /></template>
