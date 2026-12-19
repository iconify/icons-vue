<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in1dviszv.css';
import '../../css/n/n2b4zllui.css';
import '../../css/l/l-kbpzb9o.css';
import '../../css/s/s_kux380z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="n2b4zllui"/><path class="l-kbpzb9o"/><path class="s_kux380z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:hex-hex" /></template>
