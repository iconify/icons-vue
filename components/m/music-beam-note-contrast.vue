<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/n/nml20g3cj.css';
import '../../css/f/f4st27b1w.css';
import '../../css/q/q6s9lzb4m.css';
import '../../css/a/ago73wetx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="nml20g3cj"/><path class="f4st27b1w"/><path class="q6s9lzb4m"/></g><path class="ago73wetx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:music-beam-note-contrast" /></template>
