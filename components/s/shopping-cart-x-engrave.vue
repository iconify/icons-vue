<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/x10deobrw.css';
import '../../css/n/nh91u75kb.css';
import '../../css/e/ec-z1vbok.css';
import '../../css/o/ocnol1b_l.css';
import '../../css/e/e7ft8bcmq.css';
import '../../css/f/f7gj-mmsu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k x10deobrw"/><path class="nh91u75kb wm-a"/><path class="ec-z1vbok wm-shadow"/><path class="ocnol1b_l wm-k"/><path class="e7ft8bcmq wm-a"/><path class="f7gj-mmsu wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shopping-cart-x-engrave" /></template>
