<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qc3wrubzl.css';
import '../../css/i/i-c8gjbkz.css';
import '../../css/y/yfwdigbyu.css';
import '../../css/m/m-vcordhs.css';
import '../../css/d/d7n0jbbxr.css';
import '../../css/c/c-w520baf.css';
import '../../css/a/ahxrs7bqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qc3wrubzl wm-shadow"/><path class="i-c8gjbkz wm-k"/><path class="wm-k yfwdigbyu"/><path class="m-vcordhs wm-k"/><path class="d7n0jbbxr wm-k"/><path class="c-w520baf wm-k"/><path class="ahxrs7bqp wm-shine"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-pastel:arrow-big-left" /></template>
