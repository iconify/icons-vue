<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f6txxbbfa.css';
import '../../css/g/gxo705l0w.css';
import '../../css/x/x26uvrb9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f6txxbbfa"/><path class="gxo705l0w"/><path class="x26uvrb9t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:location-cross-broken" /></template>
