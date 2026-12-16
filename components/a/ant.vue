<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oa6vpjivc.css';
import '../../css/p/p8l4yj2fh.css';
import '../../css/a/apw6u5bjc.css';
import '../../css/b/b1xosfbtz.css';
import '../../css/i/i-l5gp2nv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oa6vpjivc wm-k"/><path class="p8l4yj2fh wm-k"/><path class="apw6u5bjc wm-k"/><path class="b1xosfbtz wm-a"/><path class="i-l5gp2nv wm-a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:ant" /></template>
