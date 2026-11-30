<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/p/pkrxv4k9a.css';
import '../../css/p/pv-hyjb6k.css';
import '../../css/z/z2kaosbtn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="pkrxv4k9a"/><path class="pv-hyjb6k"/><path class="z2kaosbtn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lasso-duotone" /></template>
