<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v1kkhcbak.css';
import '../../css/y/y_mjx5bcr.css';
import '../../css/h/ht7xav-2j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="v1kkhcbak"/><path class="y_mjx5bcr"/><path class="ht7xav-2j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:is-1x1" /></template>
