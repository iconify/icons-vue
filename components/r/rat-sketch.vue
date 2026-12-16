<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hvborprnc.css';
import '../../css/k/kmy6gn7qp.css';
import '../../css/g/grqyr59ag.css';
import '../../css/g/g7uh5jbgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hvborprnc"/><path class="kmy6gn7qp wm-a"/><path class="grqyr59ag wm-k"/><path class="g7uh5jbgi wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rat-sketch" /></template>
