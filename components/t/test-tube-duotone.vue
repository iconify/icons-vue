<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/o/oq5zb4b0v.css';
import '../../css/t/tdkluy51h.css';
import '../../css/e/egbb448cf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="oq5zb4b0v"/><path class="tdkluy51h"/><path class="egbb448cf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:test-tube-duotone" /></template>
