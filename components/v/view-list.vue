<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m_vr7bc7b.css';
import '../../css/g/g4akztbok.css';
import '../../css/k/kafztim6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="m_vr7bc7b"/><rect class="g4akztbok"/><rect class="kafztim6a"/><line x1="10.5" x2="21" y1="5.5" y2="5.5"/><line x1="10.5" x2="21" y1="12" y2="12"/><line x1="10.5" x2="21" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:view-list" /></template>
