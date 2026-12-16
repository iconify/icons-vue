<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/uns1mcc0b.css';
import '../../css/c/c37rvmbtu.css';
import '../../css/m/mcxbl8b_y.css';
import '../../css/b/bk6y85-vc.css';
import '../../css/j/jvoi23wbq.css';
import '../../css/k/kyx7fcm3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="uns1mcc0b"/><path class="c37rvmbtu wm-k"/><path class="mcxbl8b_y wm-s"/><path class="bk6y85-vc wm-k"/><path class="jvoi23wbq wm-a"/><path class="kyx7fcm3b wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tickets-plane-sketch" /></template>
