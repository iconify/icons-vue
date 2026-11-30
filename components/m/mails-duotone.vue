<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mdjo0mb2t.css';
import '../../css/f/f0ibao7yj.css';
import '../../css/k/k9-y07bvj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mdjo0mb2t"/><path class="f0ibao7yj"/><path class="k9-y07bvj"/><path class="mdjo0mb2t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mails-duotone" /></template>
