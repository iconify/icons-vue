<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/c/c3147o8ct.css';
import '../../css/r/rw0bsnqxz.css';
import '../../css/x/x6zqmeo1v.css';
import '../../css/m/ml026yq5u.css';
import '../../css/c/c_1b3ephv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="c3147o8ct"/><path class="rw0bsnqxz"/><path class="x6zqmeo1v"/><path class="ml026yq5u"/><path class="c_1b3ephv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bow-arrow-duotone" /></template>
