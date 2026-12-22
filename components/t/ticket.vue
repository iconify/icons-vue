<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/s/s6h3fhb6g.css';
import '../../css/h/hmatt3xsk.css';
import '../../css/e/e53fu8bym.css';
import '../../css/p/pp5kuo6na.css';
import '../../css/p/pwcniabdc.css';
import '../../css/j/js32nwi5v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="s6h3fhb6g"/><path class="hmatt3xsk"/><path class="e53fu8bym"/><path class="pp5kuo6na"/><path class="pwcniabdc"/><path class="js32nwi5v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:ticket" /></template>
