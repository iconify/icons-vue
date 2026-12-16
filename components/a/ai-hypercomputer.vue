<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjhx_yb_c.css';
import '../../css/w/wh5lkab0i.css';
import '../../css/d/dtqrgfgex.css';
import '../../css/f/fm9smcbzf.css';
import '../../css/k/koesabz1w.css';
import '../../css/z/z8s9mzb9f.css';
import '../../css/i/i7fw_8y6h.css';
import '../../css/o/obhqquivf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="mjhx_yb_c"/><path class="wh5lkab0i"/><path class="dtqrgfgex"/><path class="fm9smcbzf"/><path class="koesabz1w"/><path class="z8s9mzb9f"/><path class="i7fw_8y6h"/><path class="obhqquivf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="gcp:ai-hypercomputer" /></template>
