<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hkcrf_zod.css';
import '../../css/q/qsn4a2beh.css';
import '../../css/l/l5kc6jb4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hkcrf_zod"/><path class="qsn4a2beh"/><path class="l5kc6jb4t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:buy-crypto-twotone" /></template>
