<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mdbw2slnr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mdbw2slnr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-plus-l" /></template>
