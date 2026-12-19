<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lj26c58rn.css';
import '../../css/n/n9amm9b5q.css';
import '../../css/r/rsrhfac5n.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/f/fw4-yvddq.css';
import '../../css/a/a49m97qdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lj26c58rn"/><path class="n9amm9b5q"/><path class="rsrhfac5n"/><g class="n52mgrb1s"><path class="fw4-yvddq"/><path class="a49m97qdq"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-slash-twotone" /></template>
