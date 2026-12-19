<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qe2c13y2h.css';
import '../../css/t/tk4h36tad.css';
import '../../css/i/i7y2axrpn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qe2c13y2h"/><path class="tk4h36tad"/><path class="i7y2axrpn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:backward-5-seconds-twotone" /></template>
