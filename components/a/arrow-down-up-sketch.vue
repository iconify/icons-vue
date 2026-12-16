<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fd-1p4b3q.css';
import '../../css/b/bj6g--jkk.css';
import '../../css/j/j6ql-bbsh.css';
import '../../css/b/bwjsy5vcm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fd-1p4b3q wm-k"/><path class="bj6g--jkk wm-a"/><path class="j6ql-bbsh wm-k"/><path class="bwjsy5vcm wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-down-up-sketch" /></template>
