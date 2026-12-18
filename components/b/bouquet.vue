<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g828vzbqg.css';
import '../../css/s/s605lwfvn.css';
import '../../css/b/bud7admbl.css';
import '../../css/z/zgb0ux_zd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="g828vzbqg"/><circle class="s605lwfvn"/><circle class="bud7admbl"/><line x1="12" x2="12" y1="7.25" y2="12"/><path class="zgb0ux_zd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bouquet" /></template>
