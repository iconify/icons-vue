<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/anl7hkb3u.css';
import '../../css/r/r7tj8lbnc.css';
import '../../css/e/e8xhyncjo.css';
import '../../css/s/sjli023-v.css';
import '../../css/j/j1-wp8b3c.css';
import '../../css/b/b530w_zzm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="anl7hkb3u"/><rect class="r7tj8lbnc"/><path class="e8xhyncjo"/><circle class="sjli023-v"/><circle class="j1-wp8b3c"/><line x1="10.25" x2="13.75" y1="15" y2="15"/><path class="b530w_zzm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:taxi" /></template>
