<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bpkqkccnr.css';
import '../../css/d/d5_thbkmw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bpkqkccnr"/><path class="d5_thbkmw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:linkedin" /></template>
