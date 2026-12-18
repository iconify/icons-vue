<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h835spbdu.css';
import '../../css/c/cbfh2i3qy.css';
import '../../css/c/cn7ba3r4a.css';
import '../../css/g/gr0ydpb0u.css';
import '../../css/m/m8qxq4b2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h835spbdu"/><line x1="4" x2="15" y1="20" y2="9"/><path class="cbfh2i3qy"/><circle class="cn7ba3r4a"/><circle class="gr0ydpb0u"/><circle class="m8qxq4b2w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:embedding" /></template>
