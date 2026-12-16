<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/je9ds__ta.css';
import '../../css/b/b0gx_qyvk.css';
import '../../css/q/qddlbr33o.css';
import '../../css/b/b13lzbbld.css';
import '../../css/y/yrw28xbaa.css';
import '../../css/x/xa6fqu-zf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="je9ds__ta"/><path class="b0gx_qyvk"/><path class="qddlbr33o"/><path class="b13lzbbld"/><path class="yrw28xbaa"/><path class="xa6fqu-zf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:openshift-wordmark" /></template>
