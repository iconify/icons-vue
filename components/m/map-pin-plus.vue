<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/l/lhxf968kn.css';
import '../../css/i/iueak9bhd.css';
import '../../css/i/ipdzw4ggo.css';
import '../../css/k/kyqb7vb1b.css';
import '../../css/q/qwji4w4xv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="lhxf968kn"/><path class="iueak9bhd"/><path class="ipdzw4ggo"/><path class="kyqb7vb1b"/><path class="qwji4w4xv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:map-pin-plus" /></template>
