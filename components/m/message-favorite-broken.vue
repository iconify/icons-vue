<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a-a_pe_tc.css';
import '../../css/b/bp4krwx1q.css';
import '../../css/c/ckdybgryn.css';
import '../../css/d/da4pueb-l.css';
import '../../css/d/d0355ac2a.css';
import '../../css/f/fzenas9bs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a-a_pe_tc"/><path class="bp4krwx1q"/><path class="ckdybgryn"/><path class="da4pueb-l"/><path class="d0355ac2a"/><path class="fzenas9bs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-favorite-broken" /></template>
