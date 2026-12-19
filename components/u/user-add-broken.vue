<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/faq01y-jw.css';
import '../../css/s/sphtaub1i.css';
import '../../css/y/yhxvt_bwq.css';
import '../../css/l/l4lojhqug.css';
import '../../css/u/uqj0ppbod.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="faq01y-jw"/><path class="sphtaub1i"/><path class="yhxvt_bwq"/><path class="l4lojhqug"/><path class="uqj0ppbod"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-add-broken" /></template>
