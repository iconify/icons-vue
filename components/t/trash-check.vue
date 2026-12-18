<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/agukv5yhq.css';
import '../../css/w/wf5ztgbgt.css';
import '../../css/w/w1bid8bku.css';
import '../../css/l/lxnixgbpu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="agukv5yhq"/><path class="wf5ztgbgt"/><path class="w1bid8bku"/><path class="lxnixgbpu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:trash-check" /></template>
