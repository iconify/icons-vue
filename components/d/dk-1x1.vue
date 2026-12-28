<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k337cmhlp.css';
import '../../css/r/rh3-qmjro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="k337cmhlp"/><path class="rh3-qmjro"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:dk-1x1" /></template>
