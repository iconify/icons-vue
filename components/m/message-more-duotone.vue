<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jcbc7rpks.css';
import '../../css/k/kr-k332mg.css';
import '../../css/x/x9ahn40kq.css';
import '../../css/j/jzbi-xbqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jcbc7rpks"/><path class="jcbc7rpks"/><path class="kr-k332mg"/><path class="x9ahn40kq"/><path class="jzbi-xbqf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-more-duotone" /></template>
