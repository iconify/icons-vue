<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eeyw70bnt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="eeyw70bnt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:nervous-face-in-circle" /></template>
