<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e0o98e2vd.css';
import '../../css/m/ma7hprb4n.css';
import '../../css/x/x595b7b2n.css';
import '../../css/q/q7avulbtu.css';
import '../../css/v/vrd3p_b8g.css';
import '../../css/d/d5ahi1b_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e0o98e2vd"/><path class="ma7hprb4n"/><path class="x595b7b2n"/><path class="q7avulbtu"/><path class="vrd3p_b8g"/><path class="d5ahi1b_n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:voices-filled" /></template>
