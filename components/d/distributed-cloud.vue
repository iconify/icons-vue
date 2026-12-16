<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mjhx_yb_c.css';
import '../../css/p/pbudkqucx.css';
import '../../css/f/f2h9lqb3q.css';
import '../../css/w/wxzxeiaae.css';
import '../../css/l/lolqdzbmg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="mjhx_yb_c"/><path class="pbudkqucx"/><path class="f2h9lqb3q"/><path class="wxzxeiaae"/><path class="lolqdzbmg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="gcp:distributed-cloud" /></template>
