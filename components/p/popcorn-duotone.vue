<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bs5vd01ch.css';
import '../../css/g/gjs6zqb7z.css';
import '../../css/r/rzomu099o.css';
import '../../css/v/vlbhumbdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bs5vd01ch"/><path class="gjs6zqb7z"/><path class="rzomu099o"/><path class="vlbhumbdf"/><path class="bs5vd01ch"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:popcorn-duotone" /></template>
