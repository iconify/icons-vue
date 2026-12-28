<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rv8_5g1qm.css';
import '../../css/s/s0n2a-kad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="rv8_5g1qm"/><path class="s0n2a-kad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:eu-4x3" /></template>
