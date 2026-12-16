<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ph4-j7bom.css';
import '../../css/c/chz3t724v.css';
import '../../css/f/fblcyyqvf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ph4-j7bom"/><path class="chz3t724v"/><path class="fblcyyqvf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:rutube" /></template>
