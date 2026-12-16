<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sl7irgi9m.css';
import '../../css/x/xh7dkub7z.css';
import '../../css/x/xisp45bgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sl7irgi9m"/><path class="wm-a xh7dkub7z"/><path class="wm-a xisp45bgi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:beef" /></template>
