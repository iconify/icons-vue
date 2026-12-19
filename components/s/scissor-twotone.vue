<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/heeb9jb5f.css';
import '../../css/l/lwbbgjbrd.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/y/y-tpoebrc.css';
import '../../css/z/zqgv8ybtd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="heeb9jb5f"/><path class="lwbbgjbrd"/><g class="n52mgrb1s"><path class="y-tpoebrc"/><path class="zqgv8ybtd"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:scissor-twotone" /></template>
