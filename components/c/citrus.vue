<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/exwrc0-ch.css';
import '../../css/y/y-j__1btu.css';
import '../../css/x/x_46459jp.css';
import '../../css/p/p5m26asnt.css';
import '../../css/q/qtu5kjfhe.css';
import '../../css/l/luin153tt.css';
import '../../css/p/pmqugzrfz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="exwrc0-ch"><circle class="wm-shadow y-j__1btu"/><circle class="wm-shadow x_46459jp"/><circle class="p5m26asnt wm-shadow"/><circle class="qtu5kjfhe wm-k"/><circle class="luin153tt wm-k"/><path class="pmqugzrfz wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:citrus" /></template>
