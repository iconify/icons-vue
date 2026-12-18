<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kof7cbc3v.css';
import '../../css/i/id5zqsbzk.css';
import '../../css/f/fqen3cb4s.css';
import '../../css/m/mvu9pobrf.css';
import '../../css/f/frmvewkfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kof7cbc3v"/><path class="id5zqsbzk"/><path class="fqen3cb4s"/><path class="mvu9pobrf"/><path class="frmvewkfm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:air-conditioner" /></template>
