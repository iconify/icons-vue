<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v7_5x7vdt.css';
import '../../css/q/qtthnvb4a.css';
import '../../css/v/vn5l2ybhn.css';
import '../../css/d/d6_g8ebvq.css';
import '../../css/d/dqr535_tj.css';
import '../../css/z/znmttybxw.css';
import '../../css/u/uajjbqbno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v7_5x7vdt wm-shadow"/><path class="qtthnvb4a"/><path class="vn5l2ybhn"/><path class="d6_g8ebvq"/><path class="dqr535_tj"/><path class="wm-shine znmttybxw"/><path class="uajjbqbno"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-plush:arrow-big-down" /></template>
