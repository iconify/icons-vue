<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ryox6dbnk.css';
import '../../css/r/rktpgcbyo.css';
import '../../css/z/zipd-3s_h.css';
import '../../css/u/ur9xeyfit.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ryox6dbnk wm-k"/><path class="rktpgcbyo wm-k"/><path class="wm-deco zipd-3s_h"/><path class="ur9xeyfit wm-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:champagne-toast" /></template>
