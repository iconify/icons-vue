<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/g/g18inpblj.css';
import '../../css/i/iuqe5z9it.css';
import '../../css/z/zcol67bkk.css';
import '../../css/z/z9y9lab9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="g18inpblj"/><path class="iuqe5z9it wm-k"/><path class="wm-k zcol67bkk"/><path class="wm-a z9y9lab9n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rugby-sketch" /></template>
