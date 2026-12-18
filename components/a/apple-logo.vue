<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eeyhaqbzt.css';
import '../../css/r/rraxoyb0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eeyhaqbzt"/><path class="rraxoyb0x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:apple-logo" /></template>
