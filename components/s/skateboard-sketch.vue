<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/szqji1bka.css';
import '../../css/c/c_l_cpept.css';
import '../../css/o/o4hcilcbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="szqji1bka wm-k"/><path class="c_l_cpept wm-k"/><path class="o4hcilcbq wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:skateboard-sketch" /></template>
