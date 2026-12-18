<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ec11apb8c.css';
import '../../css/l/l71s_rb5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ec11apb8c"/><path class="l71s_rb5z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:komprise" /></template>
