<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/efv08rb7d.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y5mcnlb9h.css';
import '../../css/l/leqo6kb5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="efv08rb7d secondary"/><g class="dt0cm9dhy primary"><path class="y5mcnlb9h"/><path class="leqo6kb5z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-g-duo" /></template>
