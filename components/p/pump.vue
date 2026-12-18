<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ika4zzb5g.css';
import '../../css/s/syi0t-b2k.css';
import '../../css/n/nmgcracbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ika4zzb5g"/><circle class="syi0t-b2k"/><path class="nmgcracbs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pump" /></template>
