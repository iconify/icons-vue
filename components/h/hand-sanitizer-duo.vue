<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rt7zwjbnd.css';
import '../../css/j/jab19tb5r.css';
import '../../css/d/dsw0gkb3y.css';
import '../../css/k/kd5qub8gb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rt7zwjbnd"/><path class="jab19tb5r wm-a"/><path class="dsw0gkb3y"/><path class="kd5qub8gb wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:hand-sanitizer-duo" /></template>
