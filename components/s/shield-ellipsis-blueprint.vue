<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/c/c16lvpbmd.css';
import '../../css/y/ybg4dy4vm.css';
import '../../css/r/rbzq4bjzv.css';
import '../../css/p/p29my7dtm.css';
import '../../css/c/cw7ditbsp.css';
import '../../css/t/t2d-3xa1h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="c16lvpbmd wm-deco"/><path class="wm-deco ybg4dy4vm"/><path class="rbzq4bjzv wm-deco"/><path class="p29my7dtm wm-k"/><path class="cw7ditbsp wm-a"/><path class="t2d-3xa1h wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shield-ellipsis-blueprint" /></template>
