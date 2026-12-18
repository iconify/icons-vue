<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqdgeacvo.css';
import '../../css/l/lr-fv993b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="wqdgeacvo"/><path class="lr-fv993b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:webssh-dark" /></template>
