<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p54v12bco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="p54v12bco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:handwheel" /></template>
