<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/anhbg0brz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="anhbg0brz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:passwork-bridge-light" /></template>
