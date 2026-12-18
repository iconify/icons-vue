<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/z/zczna5b9p.css';
import '../../css/c/cbqlyac2r.css';
import '../../css/b/bxrfhtbqm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="zczna5b9p"/><path class="cbqlyac2r"/><path class="bxrfhtbqm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:fish" /></template>
