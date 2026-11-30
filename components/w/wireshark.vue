<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u84szxbiv.css';
import '../../css/f/f23iffplb.css';
import '../../css/k/kqc29hb8u.css';
import '../../css/v/vtf-p5qro.css';
import '../../css/c/c_zkgfbsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<defs><linearGradient id="SVGY93lPeXF"><stop offset="0" class="u84szxbiv"/><stop offset=".5" class="f23iffplb"/><stop offset="1" class="kqc29hb8u"/></linearGradient><linearGradient id="SVG5T1Iqb5F" x1="566.602" x2="818.223" y1="138.441" y2="138.441" gradientTransform="translate(-310.633 -84.28)" gradientUnits="userSpaceOnUse" href="#SVGY93lPeXF"/></defs><path fill="url(#SVG5T1Iqb5F)" transform="translate(-130.225 34.592)scale(.50875)" class="vtf-p5qro"/><path fill="url(#SVG5T1Iqb5F)" transform="translate(-130.225 34.592)scale(.50875)" class="c_zkgfbsc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:wireshark" /></template>
