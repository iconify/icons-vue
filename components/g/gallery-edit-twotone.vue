<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s__8w9brr.css';
import '../../css/a/anbeooe_n.css';
import '../../css/z/zo0lxc0tc.css';
import '../../css/z/zhdkqnj6z.css';
import '../../css/r/r0-34wdpx.css';
import '../../css/a/aqt_srb8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="s__8w9brr"/><path class="anbeooe_n"/><g class="zo0lxc0tc"><path class="zhdkqnj6z"/><path class="r0-34wdpx"/></g><path class="aqt_srb8c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-edit-twotone" /></template>
