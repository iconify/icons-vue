<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/p/p9x28zbxj.css';
import '../../css/a/a1l70cc7c.css';
import '../../css/r/rajdm55ll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="p9x28zbxj"/><path class="a1l70cc7c"/><path class="rajdm55ll"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:route-arrow-right-duotone" /></template>
